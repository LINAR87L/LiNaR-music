import { createClient } from '@supabase/supabase-js'

const supabaseUrl =
https://hlnxtzgokcxtevfujkec.supabase.co
const supabaseAnonKey = 'sb_publishable_TeqJF59HNlLmh7689dgfjA_J3PRHCYp'
const supabase = createClient(supabaseUrl, supabaseAnonKey)

async function signUpUser(email, password, username) {
  const { data, error } = await supabase.auth.signUp({
    email,
    password,
    options: { data: { username } }
  })
  if (error) alert('Ошибка: ' + error.message)
  else alert('Регистрация успешна!')
}

async function signInUser(email, password) {
  const { data, error } = await supabase.auth.signInWithPassword({ email, password })
  if (error) alert('Ошибка входа: ' + error.message)
  else initOnlineStatus(data.user)
}

async function initOnlineStatus(user) {
  const { data: profile } = await supabase
    .from('profiles')
    .select('username')
    .eq('id', user.id)
    .single()

  const room = supabase.channel('online-users', {
    config: { presence: { key: user.id } }
  })

  room
    .on('presence', { event: 'sync' }, () => {
      const state = room.presenceState()
      const onlineUsers = Object.values(state).flat()
      console.log('Пользователи онлайн:', onlineUsers)
    })
    .subscribe(async (status) => {
      if (status === 'SUBSCRIBED') {
        await room.track({
          user_id: user.id,
          username: profile?.username || 'Слушатель',
          online_at: new Date().toISOString()
        })
      }
    })
}
обновление 

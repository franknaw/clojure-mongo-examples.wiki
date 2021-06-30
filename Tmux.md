* TMUX
** Pairing
+ `tmux new-session -s shared` (first person creates a session)
+ `sudo tmux a -t shared` (second person joins)
+ consider using `wall` for communication (also `say` on OSX)
** Basics
+ tmux: start tmux server (command bar will show up at bottom)
+ command bar: asterisk indicates current window
+ C-b : send command to tmux
+ exit: ends shell (whether it's a window or pane)
** Windows
+ C-b c: create new window
+ C-b ,: rename window
+ C-b w: list of windows
+ C-b n/p: previous/next window
+ C-b l: last window
+ C-b &: kill current window
** Panes
+ C-b %: split vertically
+ C-b ": split horizontally
+ C-b o: cycle panes
+ C-b x: kill current pane
+ C-b z: zoom current pane (again to go back to unzoomed)
+ C-b space: cycle layouts (vert split, quadnrant, etc. - cool stuff)
+ C-b { or }: Swap current pane with previous/next pane
** Sessions
+ tmux new -s test (creates new session called test)
+ tmux ls (ls is short for list-sessions)
+ tmux a -t test (attach to session called test)
+ tmux kill-session -t test
+ C-b $: rename current session
+ C-b d (detach from tmux session, but it will still be running)
** PROBLEMS/SOLUTIONS
+ I can't scroll in the pane!
  + C-b [: then use normal nav keys to move around. q to quit scroll mode.
** Customizing
+ Edit ~/.tmux.conf, then: tmux source-file ~/.tmux.conf
** How to Copy/Paste
+ C-b [: enter copy mode
+ C-b ]: paste buffer contents
+ C-b =: list all paste buffers and paste one
** Useful
+ C-b !: pop out a pane into a window
** Scripting (shell script)
*** Create a session and run commands in it
+ create new session (-d: detached)
  + tmux new -s test -d
+ send command to this session (C-m: carriage return)
  + tmux send-keys -t test 'ls' C-m
+ send another command
  + tmux send-keys -t test 'echo "hi"' C-m 'echo "there"' C-m
+ tmux attach -t test (to attach to it, that is, view it)
*** Create session with panes
+ tmux new -s test -d
+ create two panes:
  + tmux split-window -v -t test
+ send command to second pane (0.1: first window (0), second pane (1))
  + tmux send-keys -t test:0.1 'ls' C-m
+ tmux attach -t test
*** Execute script
+ ./tmux-script.sh
** Scripting (tmux conf script)
+ Execute script from within tmux:
  + tmux source-file ~/Dropbox/Config/tmux-docker.conf

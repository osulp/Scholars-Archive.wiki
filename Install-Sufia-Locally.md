1. Make sure Java is above 1.8
`brew tap caskroom/cask
brew install brew-cask
brew cask install java`
2. rake jetty:clean
3. rake sufia:jetty:config
4. rake jetty:start
5. resque-pool --daemon --environment development start
6. redis-server
7. rake engine_cart:clean
8. rake engine_cart:generate
9. add characterization
10. rake spec
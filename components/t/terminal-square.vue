<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/r/rnzrkhbzk.css';
import '../../css/s/sul8xtbfm.css';
import '../../css/f/fj17ykbet.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="rnzrkhbzk"/><path class="sul8xtbfm"/><path class="fj17ykbet"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:terminal-square" /></template>

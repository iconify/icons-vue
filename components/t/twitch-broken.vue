<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/l/l6jwyyb4i.css';
import '../../css/m/mhfgenk3f.css';
import '../../css/b/bs9njobkk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="l6jwyyb4i"/><path class="mhfgenk3f"/><path class="bs9njobkk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:twitch-broken" /></template>

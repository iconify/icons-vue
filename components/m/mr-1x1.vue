<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w37bw-bot.css';
import '../../css/u/uu24dcc0l.css';
import '../../css/f/fqr3e8v6q.css';
import '../../css/s/sfztxg--y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="w37bw-bot"/><path class="uu24dcc0l"/><path class="fqr3e8v6q"/><path class="sfztxg--y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:mr-1x1" /></template>

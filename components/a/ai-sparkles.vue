<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/c/cp29prb8r.css';
import '../../css/g/gyc8b3gcd.css';
import '../../css/l/lgndc7beg.css';
import '../../css/b/bb9-j63zb.css';
import '../../css/q/qh05kjbua.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="cp29prb8r"/><path class="gyc8b3gcd"/><path class="lgndc7beg"/><path class="bb9-j63zb"/><path class="qh05kjbua"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:ai-sparkles" /></template>

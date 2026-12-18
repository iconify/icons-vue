<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/l/lryy93byj.css';
import '../../css/p/p8_a1977c.css';
import '../../css/j/j9oibyb_g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="lryy93byj"/><path class="p8_a1977c"/><path class="j9oibyb_g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:mail-new" /></template>

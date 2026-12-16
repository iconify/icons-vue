<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/y/yfjtd7bwe.css';
import '../../css/a/at5khsshs.css';
import '../../css/w/w63kddbyp.css';
import '../../css/m/mti16y02z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k yfjtd7bwe"/><path class="at5khsshs wm-shadow"/><path class="w63kddbyp wm-k"/><path class="mti16y02z wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:avocado-engrave" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w71_2dbcm.css';
import '../../css/f/fzn7vy2vy.css';
import '../../css/p/py5l8rjyi.css';
import '../../css/c/cn3yy1b0r.css';
import '../../css/k/krbtkob6x.css';
import '../../css/b/brih618sy.css';
import '../../css/v/v-g72r3lt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<rect class="w71_2dbcm"/><path class="fzn7vy2vy"/><path class="py5l8rjyi"/><path class="cn3yy1b0r"/><path class="krbtkob6x"/><path class="brih618sy"/><path class="v-g72r3lt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:kwant" /></template>

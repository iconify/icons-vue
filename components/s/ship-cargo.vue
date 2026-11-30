<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/sx7ks_bew.css';
import '../../css/x/xhoh5ub6f.css';
import '../../css/n/n7l95_b9w.css';
import '../../css/f/fg9nxhbhw.css';
import '../../css/r/rt7iyh-yh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="sx7ks_bew"/><path class="xhoh5ub6f"/><path class="n7l95_b9w"/><path class="fg9nxhbhw"/><path class="rt7iyh-yh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ship-cargo" /></template>

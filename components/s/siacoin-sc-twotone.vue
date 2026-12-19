<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/p/pt-5-7b8m.css';
import '../../css/a/ap4vhkb9k.css';
import '../../css/d/dmz-0sbre.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="pt-5-7b8m"/><path class="ap4vhkb9k"/><path class="dmz-0sbre"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:siacoin-sc-twotone" /></template>

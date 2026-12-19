<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/s/s91xdm3xk.css';
import '../../css/h/h81grfqvz.css';
import '../../css/m/mn2xkccnm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="s91xdm3xk"/><path class="h81grfqvz"/><path class="mn2xkccnm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:like-tag-broken" /></template>

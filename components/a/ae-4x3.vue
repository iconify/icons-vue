<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w3qyotkzp.css';
import '../../css/d/dwdj3_b_r.css';
import '../../css/r/r38kscbse.css';
import '../../css/l/ls420-bay.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="w3qyotkzp"/><path class="dwdj3_b_r"/><path class="r38kscbse"/><path class="ls420-bay"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:ae-4x3" /></template>

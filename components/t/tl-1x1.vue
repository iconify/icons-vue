<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q-afonb4l.css';
import '../../css/n/nakvj-b_m.css';
import '../../css/c/covgrc7ct.css';
import '../../css/e/edj0wgf1r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="q-afonb4l"/><path class="nakvj-b_m"/><path class="covgrc7ct"/><path class="edj0wgf1r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:tl-1x1" /></template>

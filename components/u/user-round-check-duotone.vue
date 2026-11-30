<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/ri7zk5bni.css';
import '../../css/j/jftc9fpkx.css';
import '../../css/t/tqjv66bis.css';
import '../../css/q/ql9w4rbqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ri7zk5bni"/><path class="jftc9fpkx"/><path class="tqjv66bis"/><path class="jftc9fpkx"/><path class="ql9w4rbqj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:user-round-check-duotone" /></template>

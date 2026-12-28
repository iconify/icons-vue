<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x2ob6bc_q.css';
import '../../css/p/puz9n3kgj.css';
import '../../css/c/cpfbo7rrl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="x2ob6bc_q"/><path class="puz9n3kgj"/><path class="cpfbo7rrl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cr-1x1" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zistk-b0s.css';
import '../../css/o/owfn5sxxm.css';
import '../../css/p/pt-3kkb2k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zistk-b0s"/><path class="zistk-b0s"/><path class="owfn5sxxm"/><path class="pt-3kkb2k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:message-square-plus-duotone" /></template>

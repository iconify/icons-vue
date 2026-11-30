<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xs85jcccc.css';
import '../../css/e/e4qmphr2i.css';
import '../../css/d/dttrb8bpl.css';
import '../../css/t/tdjtmbjrf.css';
import '../../css/e/ek8orrb2u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xs85jcccc"/><path class="e4qmphr2i"/><path class="dttrb8bpl"/><path class="tdjtmbjrf"/><path class="ek8orrb2u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:user-round-star-filled" /></template>

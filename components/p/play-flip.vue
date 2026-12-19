<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/glwx2cc2q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="glwx2cc2q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:play-flip" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d1s5fbjum.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d1s5fbjum"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:server-node-3" /></template>

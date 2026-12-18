<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ayyi8ocjm.css';
import '../../css/f/fh5mj4u8q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ayyi8ocjm"/><path class="fh5mj4u8q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:log-out-right-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lcr9jkwrq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lcr9jkwrq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shader-effect" /></template>

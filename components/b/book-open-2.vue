<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mj89o3mnm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mj89o3mnm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:book-open-2" /></template>

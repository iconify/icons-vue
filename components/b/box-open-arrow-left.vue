<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/usi7p7jmo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="usi7p7jmo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:box-open-arrow-left" /></template>

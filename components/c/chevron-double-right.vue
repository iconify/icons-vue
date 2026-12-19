<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dy2ce7qww.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dy2ce7qww"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:chevron-double-right" /></template>

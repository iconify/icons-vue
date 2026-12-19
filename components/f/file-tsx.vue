<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hj9eefw5z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hj9eefw5z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-tsx" /></template>

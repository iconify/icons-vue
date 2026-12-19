<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fyimktb6c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fyimktb6c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:rainbow" /></template>

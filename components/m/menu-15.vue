<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w6ee-bc6q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w6ee-bc6q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:menu-15" /></template>

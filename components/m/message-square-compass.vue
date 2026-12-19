<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nl3kz9h-i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nl3kz9h-i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-compass" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bl0oetbot.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bl0oetbot"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:message-square-arrow-right" /></template>

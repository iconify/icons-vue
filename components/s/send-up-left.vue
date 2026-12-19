<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/anqu0dbne.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="anqu0dbne"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:send-up-left" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yafx1lxno.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yafx1lxno"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:preact-logo-filled" /></template>

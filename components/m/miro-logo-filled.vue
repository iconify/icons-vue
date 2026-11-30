<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ypmw-9byb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ypmw-9byb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:miro-logo-filled" /></template>

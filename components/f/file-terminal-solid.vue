<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vbxc8abdu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vbxc8abdu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-terminal-solid" /></template>

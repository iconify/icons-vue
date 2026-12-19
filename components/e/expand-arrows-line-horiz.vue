<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s90w7ibfg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s90w7ibfg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:expand-arrows-line-horiz" /></template>

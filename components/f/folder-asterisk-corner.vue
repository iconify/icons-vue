<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kaok1lb-p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kaok1lb-p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:folder-asterisk-corner" /></template>

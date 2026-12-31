<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/buim_pb5j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="buim_pb5j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="codex:video-off" /></template>

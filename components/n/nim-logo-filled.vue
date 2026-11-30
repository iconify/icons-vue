<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lrc-po0ln.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lrc-po0ln"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nim-logo-filled" /></template>

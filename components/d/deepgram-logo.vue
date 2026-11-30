<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a2h_wg9xk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a2h_wg9xk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:deepgram-logo" /></template>

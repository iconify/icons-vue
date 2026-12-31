<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ewc6v_onl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ewc6v_onl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:terminal-off" /></template>

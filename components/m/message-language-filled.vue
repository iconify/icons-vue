<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rs1ny-wus.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rs1ny-wus"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:message-language-filled" /></template>

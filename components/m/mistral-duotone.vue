<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vhr9egw9x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary vhr9egw9x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:mistral-duotone" /></template>

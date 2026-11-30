<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kqpgdlldj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kqpgdlldj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:icons8-logo" /></template>

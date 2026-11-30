<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mzmde1eda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mzmde1eda"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:puppet-logo" /></template>

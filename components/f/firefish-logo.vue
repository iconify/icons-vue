<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eo3aevc1j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eo3aevc1j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:firefish-logo" /></template>

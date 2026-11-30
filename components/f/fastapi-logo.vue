<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/crpd7g7xp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="crpd7g7xp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fastapi-logo" /></template>

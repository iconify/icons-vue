<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cwgk9371f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cwgk9371f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:scrimba-logo-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/me3xv0b3a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="me3xv0b3a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:moonrepo-logo" /></template>

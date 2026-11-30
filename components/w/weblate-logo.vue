<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/voc4fibft.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="voc4fibft"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:weblate-logo" /></template>

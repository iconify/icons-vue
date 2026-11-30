<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zpqfivb6l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zpqfivb6l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:processing-foundation-logo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jo0fvj12h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jo0fvj12h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:elephant-solid" /></template>

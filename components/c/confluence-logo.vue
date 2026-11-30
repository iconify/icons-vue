<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gda95_2-f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gda95_2-f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:confluence-logo" /></template>

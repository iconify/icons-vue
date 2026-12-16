<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i7boolbam.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i7boolbam"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:google-drive" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xlq0h0wkf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xlq0h0wkf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:speaker" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g3yirn23y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g3yirn23y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:oval" /></template>

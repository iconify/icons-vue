<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ksx3xi69a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ksx3xi69a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:folder-record-solid" /></template>

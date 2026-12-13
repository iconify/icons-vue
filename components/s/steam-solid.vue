<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrjy3rbqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nrjy3rbqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:steam-solid" /></template>

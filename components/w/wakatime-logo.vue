<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w2-03bbid.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w2-03bbid"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:wakatime-logo" /></template>

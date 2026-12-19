<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kkve9wb8g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kkve9wb8g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-voicemail" /></template>

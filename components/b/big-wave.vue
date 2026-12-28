<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/itimf2_ba.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="itimf2_ba"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:big-wave" /></template>

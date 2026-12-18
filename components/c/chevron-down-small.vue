<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z0ncn7p3d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z0ncn7p3d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:chevron-down-small" /></template>

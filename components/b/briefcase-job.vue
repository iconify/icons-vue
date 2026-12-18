<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vg-ddvu-k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vg-ddvu-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:briefcase-job" /></template>

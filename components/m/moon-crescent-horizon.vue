<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vsad-8bry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vsad-8bry"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:moon-crescent-horizon" /></template>

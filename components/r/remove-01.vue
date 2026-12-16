<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qzzf9xsie.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qzzf9xsie"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="hugeicons:remove-01" /></template>

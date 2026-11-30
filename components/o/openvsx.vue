<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lfny_evcn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lfny_evcn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="simple-icons:openvsx" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vfk2dz9ub.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vfk2dz9ub"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:keyboard-shift-filled" /></template>

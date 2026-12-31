<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m-_v57boy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m-_v57boy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:live-view-off" /></template>

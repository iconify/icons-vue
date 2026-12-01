<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fb7ntrc2q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fb7ntrc2q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:map-east-filled" /></template>

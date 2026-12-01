<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/heejfjbcd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="heejfjbcd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:package-filled" /></template>

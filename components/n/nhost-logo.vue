<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h15khabqe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h15khabqe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nhost-logo" /></template>

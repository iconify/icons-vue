<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z_qh59-dz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z_qh59-dz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:person-mind-body" /></template>

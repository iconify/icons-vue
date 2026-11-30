<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/ttwghhbxw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ttwghhbxw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:datagrip-logo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k8v2lwb_a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k8v2lwb_a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hexo-logo-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k6j33-bkw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k6j33-bkw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:openzeppelin-logo-filled" /></template>

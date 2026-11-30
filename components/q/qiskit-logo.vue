<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tndo7u4re.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tndo7u4re"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:qiskit-logo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l8_jdtj6l.css';
import '../../css/g/g5i6n4fop.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l8_jdtj6l"/><path class="g5i6n4fop"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:copy-duo-solid" /></template>

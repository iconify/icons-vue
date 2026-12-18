<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e8y5w0ajp.css';
import '../../css/p/p742_mbmf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e8y5w0ajp"/><path class="p742_mbmf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:multiple-cross-cancel-circle-duo-stroke" /></template>

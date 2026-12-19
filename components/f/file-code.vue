<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9ui6z_jc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s9ui6z_jc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-code" /></template>

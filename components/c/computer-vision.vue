<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrpf_dbzw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nrpf_dbzw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer-vision" /></template>

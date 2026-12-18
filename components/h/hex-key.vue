<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bk6s3g_0u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bk6s3g_0u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hex-key" /></template>

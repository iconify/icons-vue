<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sct9y0xjj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sct9y0xjj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-couchdb-logo-filled" /></template>

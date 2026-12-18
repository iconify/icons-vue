<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ncdikuf1v.css';
import '../../css/q/qfh5hyi2v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ncdikuf1v"/><path class="qfh5hyi2v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:printer-duo-solid" /></template>

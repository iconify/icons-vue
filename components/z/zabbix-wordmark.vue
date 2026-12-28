<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p3qs_nbnv.css';
import '../../css/a/awi98hbwa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="p3qs_nbnv"/><path class="awi98hbwa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:zabbix-wordmark" /></template>

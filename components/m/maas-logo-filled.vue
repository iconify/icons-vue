<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qysl8drky.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qysl8drky"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:maas-logo-filled" /></template>

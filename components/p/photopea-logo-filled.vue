<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ymi6jwb9m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ymi6jwb9m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:photopea-logo-filled" /></template>

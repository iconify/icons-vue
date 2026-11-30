<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ymv-1pbsw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ymv-1pbsw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:novu-logo-filled" /></template>

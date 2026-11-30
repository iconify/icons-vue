<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/an2mto7ov.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="an2mto7ov"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:clickup-logo-filled" /></template>

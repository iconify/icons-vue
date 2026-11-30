<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pgg93ktym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pgg93ktym"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:opsgenie-logo-filled" /></template>

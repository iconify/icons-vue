<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hon1hya7x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="hon1hya7x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:osv-scanner-dark" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pzhv2-15m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pzhv2-15m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:vault-filled" /></template>

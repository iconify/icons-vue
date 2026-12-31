<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ltq6mba6t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ltq6mba6t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-bitcoin" /></template>

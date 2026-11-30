<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k99r81pde.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k99r81pde"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:dask-logo-filled" /></template>

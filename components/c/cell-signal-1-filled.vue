<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ezyq0ckgv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ezyq0ckgv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:cell-signal-1-filled" /></template>

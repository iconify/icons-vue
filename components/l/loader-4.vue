<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrxu8bcvn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nrxu8bcvn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:loader-4" /></template>

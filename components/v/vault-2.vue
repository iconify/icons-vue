<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t4vm3tbbu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t4vm3tbbu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:vault-2" /></template>

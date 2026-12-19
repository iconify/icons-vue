<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m-o_qvbdb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m-o_qvbdb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:dice-6" /></template>

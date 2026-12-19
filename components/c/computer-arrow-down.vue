<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gql_xgbsl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gql_xgbsl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:computer-arrow-down" /></template>

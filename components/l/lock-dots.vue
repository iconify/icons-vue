<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dbt-bl3yq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dbt-bl3yq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lock-dots" /></template>

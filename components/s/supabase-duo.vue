<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v7s5g7jpp.css';
import '../../css/d/drjoy9w4o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="secondary v7s5g7jpp"/><path class="drjoy9w4o primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:supabase-duo" /></template>

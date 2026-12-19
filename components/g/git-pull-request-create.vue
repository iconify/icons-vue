<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lb9mepb7m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lb9mepb7m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-pull-request-create" /></template>

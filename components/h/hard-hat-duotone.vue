<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/w/wu1kwxb6y.css';
import '../../css/h/h-f8vdb8k.css';
import '../../css/e/eb8q9wbgb.css';
import '../../css/v/vmyh4gfku.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="wu1kwxb6y"/><path class="h-f8vdb8k"/><path class="eb8q9wbgb"/><path class="vmyh4gfku"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hard-hat-duotone" /></template>

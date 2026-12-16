<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c8isrwevn.css';
import '../../css/a/a32cnnbml.css';
import '../../css/d/d1emcj9db.css';
import '../../css/l/luevtxusz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c8isrwevn wm-k"/><path class="a32cnnbml wm-k"/><path class="d1emcj9db wm-k"/><path class="luevtxusz wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:abacus" /></template>

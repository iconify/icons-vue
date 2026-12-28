<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tk6pn2brg.css';
import '../../css/d/dwt66o96v.css';
import '../../css/c/cx15zb7wo.css';
import '../../css/p/p9_tjxb5t.css';
import '../../css/v/vn1itb-0u.css';
import '../../css/e/e9348phnl.css';
import '../../css/m/mawgkib0f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="tk6pn2brg"/><path class="dwt66o96v"/><circle class="cx15zb7wo"/><path class="p9_tjxb5t"/><path class="vn1itb-0u"/><path class="e9348phnl"/><path class="mawgkib0f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:cx-4x3" /></template>

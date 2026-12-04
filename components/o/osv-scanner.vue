<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ypp8rvd_o.css';
import '../../css/y/y9fxnc-sk.css';
import '../../css/q/qsa1mwkvw.css';
import '../../css/m/mz737w0my.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<circle class="ypp8rvd_o"/><path class="y9fxnc-sk"/><path class="qsa1mwkvw"/><path class="mz737w0my"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:osv-scanner" /></template>
